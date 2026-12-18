<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/agcsi-bjr.css';
import '../../css/v/v34c7nyie.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="agcsi-bjr"/><path class="v34c7nyie"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:search-big-contrast" {...props}></Icon>
