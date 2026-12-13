<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/g/gndi4-bnc.css';
import '../../css/i/i4otppbpm.css';
import '../../css/h/h1-5bjczp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="gndi4-bnc"/><path class="i4otppbpm"/><path class="h1-5bjczp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:jira" {...props}></Icon>
