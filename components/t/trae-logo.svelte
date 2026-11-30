<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f5xzh5b3n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f5xzh5b3n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:trae-logo" {...props}></Icon>
