<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l-cqh0dzg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l-cqh0dzg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:thermometer-hot" {...props}></Icon>
