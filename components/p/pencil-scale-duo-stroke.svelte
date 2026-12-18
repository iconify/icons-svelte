<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ylli5r-qj.css';
import '../../css/a/akqkebvvw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ylli5r-qj"/><path class="akqkebvvw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:pencil-scale-duo-stroke" {...props}></Icon>
