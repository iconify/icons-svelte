<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j8q0ecczi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="j8q0ecczi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:justified-text" {...props}></Icon>
