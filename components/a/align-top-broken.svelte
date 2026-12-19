<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/w/wdptm8grc.css';
import '../../css/a/apokosb3f.css';
import '../../css/k/kco8n2b0o.css';
import '../../css/x/xcoxr1bib.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="wdptm8grc"/><path class="apokosb3f"/><path class="kco8n2b0o"/><path class="xcoxr1bib"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:align-top-broken" {...props}></Icon>
