<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dg1vyli3z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dg1vyli3z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:table-border-none" {...props}></Icon>
