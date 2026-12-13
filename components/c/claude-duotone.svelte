<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vwt5b3bkk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="primary vwt5b3bkk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:claude-duotone" {...props}></Icon>
