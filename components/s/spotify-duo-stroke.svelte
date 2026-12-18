<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e8y5w0ajp.css';
import '../../css/e/e3btm9bug.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e8y5w0ajp"/><path class="e3btm9bug"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:spotify-duo-stroke" {...props}></Icon>
