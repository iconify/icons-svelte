<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pk5z684py.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="pk5z684py"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:timer-slash-light" {...props}></Icon>
