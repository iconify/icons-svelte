<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ywz117bxn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ywz117bxn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:menu-unfold" {...props}></Icon>
