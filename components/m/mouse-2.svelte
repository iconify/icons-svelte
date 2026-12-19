<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mlm4jqb6j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mlm4jqb6j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:mouse-2" {...props}></Icon>
