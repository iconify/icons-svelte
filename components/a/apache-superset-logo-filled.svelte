<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xz6bjglhu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xz6bjglhu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:apache-superset-logo-filled" {...props}></Icon>
