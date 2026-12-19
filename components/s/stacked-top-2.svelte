<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tz1vi4cqp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tz1vi4cqp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:stacked-top-2" {...props}></Icon>
