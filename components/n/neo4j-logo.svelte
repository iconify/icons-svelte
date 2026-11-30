<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kfb3bd3ay.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kfb3bd3ay"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:neo4j-logo" {...props}></Icon>
