<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o2fbw91lj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o2fbw91lj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:zap" {...props}></Icon>
