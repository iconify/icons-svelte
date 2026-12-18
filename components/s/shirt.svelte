<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jqo1wib6v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jqo1wib6v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:shirt" {...props}></Icon>
