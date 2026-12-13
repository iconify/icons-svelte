<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c6l3tcbkq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c6l3tcbkq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:chart-pie" {...props}></Icon>
