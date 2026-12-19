<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y9y5ryb7n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y9y5ryb7n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chart-percentage-column" {...props}></Icon>
