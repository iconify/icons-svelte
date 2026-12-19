<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q_pn4-bcb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q_pn4-bcb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:sort-arrow-down-9-0" {...props}></Icon>
