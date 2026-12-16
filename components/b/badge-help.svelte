<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d2kvgvbvc.css';
import '../../css/s/s3yq-ubrp.css';
import '../../css/r/rpwwxfece.css';
import '../../css/v/vanulsagg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="d2kvgvbvc"><path class="s3yq-ubrp"/><path class="rpwwxfece"/><path class="vanulsagg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-bauhaus:badge-help" {...props}></Icon>
