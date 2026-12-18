<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/ms_hsub0u.css';
import '../../css/u/u0weaub-t.css';
import '../../css/h/hi3p4-b9u.css';
import '../../css/z/zc1sx5bla.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ms_hsub0u"/><path class="u0weaub-t"/><path class="hi3p4-b9u"/><path class="zc1sx5bla"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:share-01-duo-stroke" {...props}></Icon>
