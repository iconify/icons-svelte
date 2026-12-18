<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k616xacol.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k616xacol"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:seat" {...props}></Icon>
