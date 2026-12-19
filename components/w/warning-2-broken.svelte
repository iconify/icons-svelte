<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/z/z5p-vo4og.css';
import '../../css/v/vas6i4b-i.css';
import '../../css/i/iwgvmeuuy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="z5p-vo4og"/><path class="vas6i4b-i"/><path class="iwgvmeuuy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:warning-2-broken" {...props}></Icon>
