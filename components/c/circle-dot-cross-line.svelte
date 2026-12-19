<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cwx1jlblj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cwx1jlblj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-dot-cross-line" {...props}></Icon>
