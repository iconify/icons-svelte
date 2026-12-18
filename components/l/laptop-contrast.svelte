<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a5fbxdbxs.css';
import '../../css/e/ey3mx9jwa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a5fbxdbxs"/><path class="ey3mx9jwa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:laptop-contrast" {...props}></Icon>
