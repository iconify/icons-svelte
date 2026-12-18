<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kx8zws_hx.css';
import '../../css/d/djlkcqb0v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="kx8zws_hx"/><path class="djlkcqb0v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:komprise-dark" {...props}></Icon>
