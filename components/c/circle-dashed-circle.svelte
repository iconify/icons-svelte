<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mn6z0gboq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mn6z0gboq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-dashed-circle" {...props}></Icon>
