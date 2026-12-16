<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yk_67zbda.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="yk_67zbda"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:tiger-data-dark" {...props}></Icon>
