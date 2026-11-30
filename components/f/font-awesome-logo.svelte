<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wnhlklbgi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wnhlklbgi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:font-awesome-logo" {...props}></Icon>
