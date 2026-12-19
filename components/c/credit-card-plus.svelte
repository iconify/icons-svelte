<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a0py960vl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a0py960vl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:credit-card-plus" {...props}></Icon>
