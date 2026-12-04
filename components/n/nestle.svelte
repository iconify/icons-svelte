<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b4kn7tbim.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":300,"height":82.413};
const content = `<path class="b4kn7tbim"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:nestle" {...props}></Icon>
