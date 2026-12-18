<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g6ukq300o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g6ukq300o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:search-code" {...props}></Icon>
