<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qj91_f80q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qj91_f80q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:gold" {...props}></Icon>
