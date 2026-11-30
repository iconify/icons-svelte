<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bsg43yrgz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bsg43yrgz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:apache-superset-logo" {...props}></Icon>
