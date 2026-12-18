<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qp86ncbed.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qp86ncbed"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:search-alert" {...props}></Icon>
