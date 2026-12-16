<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eq733cv-d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="eq733cv-d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:tired-face-with-z-in-circle-outline" {...props}></Icon>
