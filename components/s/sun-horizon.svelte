<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tnivq52js.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tnivq52js"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:sun-horizon" {...props}></Icon>
