<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d2kvgvbvc.css';
import '../../css/l/ldg5gjsgn.css';
import '../../css/s/stsa0hu0j.css';
import '../../css/a/aiblb2bgb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="d2kvgvbvc"><path class="ldg5gjsgn"/><path class="stsa0hu0j"/><path class="aiblb2bgb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-bauhaus:lamp-floor" {...props}></Icon>
