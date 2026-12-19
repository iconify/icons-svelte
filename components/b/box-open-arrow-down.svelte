<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/luxxweebl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="luxxweebl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:box-open-arrow-down" {...props}></Icon>
