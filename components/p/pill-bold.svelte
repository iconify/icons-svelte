<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fng6irbns.css';
import '../../css/o/onx4f3eps.css';
import '../../css/f/ft5dv1b6b.css';
import '../../css/k/k-us30byz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<mask id="SVGr0jYZbwq" width="24" height="24" x="0" y="0" maskUnits="userSpaceOnUse"><rect class="fng6irbns"/><path class="onx4f3eps"/></mask><g mask="url(#SVGr0jYZbwq)" class="ft5dv1b6b"><path class="k-us30byz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:pill-bold" {...props}></Icon>
