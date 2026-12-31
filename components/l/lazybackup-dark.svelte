<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pgthz3ftb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="pgthz3ftb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:lazybackup-dark" {...props}></Icon>
