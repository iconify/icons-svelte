<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cb6mmz86z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="cb6mmz86z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:redis" {...props}></Icon>
