<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qua5gb8sd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qua5gb8sd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:arrange-square-bold" {...props}></Icon>
