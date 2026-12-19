<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/crbhxjbsh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="crbhxjbsh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:split" {...props}></Icon>
