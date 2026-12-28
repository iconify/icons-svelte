<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/ulv7xbbdr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ulv7xbbdr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:test-tube-diagonal" {...props}></Icon>
