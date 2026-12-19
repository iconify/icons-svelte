<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sz1i0h5am.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sz1i0h5am"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:drop-shadow-up-left" {...props}></Icon>
