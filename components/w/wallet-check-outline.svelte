<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/n/nez6vr6vi.css';
import '../../css/l/lbugvmbja.css';
import '../../css/z/zd70eebli.css';
import '../../css/w/wpdz8qben.css';
import '../../css/l/l7gfy4baa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="nez6vr6vi"/><path class="lbugvmbja"/><path class="zd70eebli"/><path class="wpdz8qben"/><path class="l7gfy4baa"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:wallet-check-outline" {...props}></Icon>
