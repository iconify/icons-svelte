<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r70pcccyp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":1251.74,"height":754.67};
const content = `<path class="r70pcccyp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:docker-light" {...props}></Icon>
