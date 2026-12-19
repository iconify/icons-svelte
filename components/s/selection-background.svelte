<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gvjr92dub.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gvjr92dub"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:selection-background" {...props}></Icon>
