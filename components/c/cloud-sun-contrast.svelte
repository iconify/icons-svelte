<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ab3y9hnoq.css';
import '../../css/x/x_xzlybwj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ab3y9hnoq"/><path class="x_xzlybwj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:cloud-sun-contrast" {...props}></Icon>
