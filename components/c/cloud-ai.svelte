<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/flgq8ub9c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="flgq8ub9c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:cloud-ai" {...props}></Icon>
