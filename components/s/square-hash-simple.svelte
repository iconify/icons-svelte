<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ys9j4jyse.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ys9j4jyse"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-hash-simple" {...props}></Icon>
