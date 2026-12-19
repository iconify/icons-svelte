<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hw01--abh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hw01--abh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-dashed-pass-through" {...props}></Icon>
