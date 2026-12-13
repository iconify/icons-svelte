<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bzl0z6oct.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bzl0z6oct"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:kubernetes-solid" {...props}></Icon>
