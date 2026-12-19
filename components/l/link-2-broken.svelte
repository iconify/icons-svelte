<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/h9qem08xd.css';
import '../../css/n/nj5i4pboz.css';
import '../../css/v/v5eig6bne.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="h9qem08xd"/><path class="nj5i4pboz"/><path class="v5eig6bne"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:link-2-broken" {...props}></Icon>
