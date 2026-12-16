<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/il7wgu_pw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="il7wgu_pw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:contrast-auto-solid" {...props}></Icon>
