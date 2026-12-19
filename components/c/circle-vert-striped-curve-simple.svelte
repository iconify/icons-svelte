<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l3t4jyb5i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l3t4jyb5i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-vert-striped-curve-simple" {...props}></Icon>
