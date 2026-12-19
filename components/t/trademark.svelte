<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tppy-3ech.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tppy-3ech"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:trademark" {...props}></Icon>
