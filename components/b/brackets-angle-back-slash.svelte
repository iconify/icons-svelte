<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qbybipthi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qbybipthi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:brackets-angle-back-slash" {...props}></Icon>
