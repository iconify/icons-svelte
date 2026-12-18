<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xhb8kubdd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xhb8kubdd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:shield-x" {...props}></Icon>
