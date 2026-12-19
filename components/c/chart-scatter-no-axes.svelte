<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qz760ub9x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qz760ub9x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chart-scatter-no-axes" {...props}></Icon>
