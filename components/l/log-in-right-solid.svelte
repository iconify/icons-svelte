<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ayyi8ocjm.css';
import '../../css/z/zj6qj7blx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ayyi8ocjm"/><path class="zj6qj7blx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:log-in-right-solid" {...props}></Icon>
