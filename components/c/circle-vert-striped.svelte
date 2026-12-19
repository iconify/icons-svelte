<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z821ml5jb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z821ml5jb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-vert-striped" {...props}></Icon>
