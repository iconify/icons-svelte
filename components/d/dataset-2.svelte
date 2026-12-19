<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k890o4bla.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k890o4bla"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:dataset-2" {...props}></Icon>
