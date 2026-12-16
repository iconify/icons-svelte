<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jcx3lscph.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":1251.74,"height":754.67};
const content = `<path class="jcx3lscph"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:docker-dark" {...props}></Icon>
