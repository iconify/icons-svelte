<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yvx6omsue.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="yvx6omsue"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:database-plus-thin" {...props}></Icon>
