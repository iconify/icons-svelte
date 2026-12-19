<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ogjwe8bpc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ogjwe8bpc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:rectangle-tall-stacked" {...props}></Icon>
