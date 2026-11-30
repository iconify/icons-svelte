<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n0de2hb0y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n0de2hb0y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:cncf-logo-filled" {...props}></Icon>
