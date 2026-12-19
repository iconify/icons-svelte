<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/lauh11bsv.css';
import '../../css/n/n52mgrb1s.css';
import '../../css/z/z9foj0s3t.css';
import '../../css/e/e9e0o-9st.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lauh11bsv"/><g class="n52mgrb1s"><path class="z9foj0s3t"/><path class="e9e0o-9st"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:leaf-twotone" {...props}></Icon>
