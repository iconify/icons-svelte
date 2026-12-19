<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q-d41mbfa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q-d41mbfa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:flower-5" {...props}></Icon>
