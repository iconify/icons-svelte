<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/ru1sz1pwr.css';
import '../../css/o/oz2lvh4je.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":16,"height":16};
const content = `<path class="ru1sz1pwr"/><path class="oz2lvh4je"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qlementine-icons:ear-crossed-16" {...props}></Icon>
