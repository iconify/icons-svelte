<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jya1kmbul.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jya1kmbul"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="reicon:sketch" {...props}></Icon>
