<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/aya7l5bnk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="aya7l5bnk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:flash-circle-bold" {...props}></Icon>
