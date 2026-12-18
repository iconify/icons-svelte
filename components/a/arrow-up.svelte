<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hfvvv2bvk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hfvvv2bvk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:arrow-up" {...props}></Icon>
