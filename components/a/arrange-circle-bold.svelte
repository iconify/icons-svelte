<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ynj-bepyu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ynj-bepyu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:arrange-circle-bold" {...props}></Icon>
