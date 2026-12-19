<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qz7a_tbfa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qz7a_tbfa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:cloud-arrow-up-center" {...props}></Icon>
