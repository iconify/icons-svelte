<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yum07eb-m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yum07eb-m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:axis-3d-z" {...props}></Icon>
