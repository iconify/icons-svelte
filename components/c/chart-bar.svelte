<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v01stabrb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v01stabrb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:chart-bar" {...props}></Icon>
