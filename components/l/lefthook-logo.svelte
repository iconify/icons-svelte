<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/myri3xb6n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="myri3xb6n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:lefthook-logo" {...props}></Icon>
