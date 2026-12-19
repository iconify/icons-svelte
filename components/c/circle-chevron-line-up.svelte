<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/peq-6uczh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="peq-6uczh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-chevron-line-up" {...props}></Icon>
