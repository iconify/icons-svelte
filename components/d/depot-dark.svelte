<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ivr369bye.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":210,"height":210};
const content = `<path class="ivr369bye"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:depot-dark" {...props}></Icon>
