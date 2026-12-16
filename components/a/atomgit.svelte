<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i672k2w9i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":121,"height":28};
const content = `<path clip-rule="evenodd" class="i672k2w9i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:atomgit" {...props}></Icon>
