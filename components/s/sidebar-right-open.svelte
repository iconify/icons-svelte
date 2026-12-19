<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/be93o86lz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="be93o86lz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:sidebar-right-open" {...props}></Icon>
