<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wusjn4bla.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":300,"height":171};
const content = `<path class="wusjn4bla"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:ally-bank-light" {...props}></Icon>
