<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pemsnwbkj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pemsnwbkj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:android" {...props}></Icon>
