<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gowkt6cll.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gowkt6cll"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:shape-unite" {...props}></Icon>
