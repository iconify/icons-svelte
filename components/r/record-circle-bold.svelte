<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/al9_-ccse.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="al9_-ccse"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:record-circle-bold" {...props}></Icon>
