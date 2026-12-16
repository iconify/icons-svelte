<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sv7ay2bxn.css';
import '../../css/b/b6s3unvmj.css';
import '../../css/u/uvxfu6rvt.css';
import '../../css/v/v3f1sybek.css';
import '../../css/d/dhe_5mu0t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="b6s3unvmj wm-shadow"/><path class="uvxfu6rvt wm-shadow"/><path class="v3f1sybek"/><path class="dhe_5mu0t"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-brutal:piano" {...props}></Icon>
