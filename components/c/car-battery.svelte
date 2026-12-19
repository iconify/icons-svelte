<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p6drjc13x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p6drjc13x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:car-battery" {...props}></Icon>
