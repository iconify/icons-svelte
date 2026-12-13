<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xkunm-mqe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xkunm-mqe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:typescript-solid" {...props}></Icon>
