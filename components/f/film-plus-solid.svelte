<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u7avkrbhc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u7avkrbhc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:film-plus-solid" {...props}></Icon>
