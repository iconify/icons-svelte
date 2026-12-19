<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kx9djl7qp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kx9djl7qp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-panel-right" {...props}></Icon>
