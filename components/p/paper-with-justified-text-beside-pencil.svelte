<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/suq06abck.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="suq06abck"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:paper-with-justified-text-beside-pencil" {...props}></Icon>
