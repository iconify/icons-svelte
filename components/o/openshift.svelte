<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r0utfzj8c.css';
import '../../css/r/rkg4wzbwx.css';
import '../../css/m/m4hs_n3yj.css';
import '../../css/p/pozl01zku.css';
import '../../css/n/n2wyo1bkm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="r0utfzj8c"/><path class="rkg4wzbwx"/><path class="m4hs_n3yj"/><path class="pozl01zku"/><path class="n2wyo1bkm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:openshift" {...props}></Icon>
