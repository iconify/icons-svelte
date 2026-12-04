<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b_gdbu8ii.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":12,"height":20};
const content = `<path clip-rule="evenodd" class="b_gdbu8ii"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:twingate-light" {...props}></Icon>
