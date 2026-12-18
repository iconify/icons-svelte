<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jrh4b7bwz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jrh4b7bwz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:question-mark-circle-solid" {...props}></Icon>
