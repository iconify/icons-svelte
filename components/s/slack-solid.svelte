<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/ba58qybtb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ba58qybtb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:slack-solid" {...props}></Icon>
