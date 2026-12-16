<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dth7c-p0f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dth7c-p0f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:lungs-gloss" {...props}></Icon>
