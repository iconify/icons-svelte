<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vp4yylb5m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vp4yylb5m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:code-circle-bold" {...props}></Icon>
