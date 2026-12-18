<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zwb56acat.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zwb56acat"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:ship" {...props}></Icon>
