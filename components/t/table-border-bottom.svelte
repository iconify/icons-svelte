<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sxv2n9pdj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sxv2n9pdj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:table-border-bottom" {...props}></Icon>
