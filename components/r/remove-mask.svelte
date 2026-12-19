<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q3sa33gcz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q3sa33gcz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:remove-mask" {...props}></Icon>
