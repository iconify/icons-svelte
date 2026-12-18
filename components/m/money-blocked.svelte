<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/ml-xu4zns.css';
import '../../css/h/hgcn8iygo.css';
import '../../css/h/h7wqe9wcf.css';
import '../../css/z/zy4ckpb6c.css';
import '../../css/s/smrqubc4e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ml-xu4zns"/><path class="hgcn8iygo"/><path class="h7wqe9wcf"/><path class="zy4ckpb6c"/><path class="smrqubc4e"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:money-blocked" {...props}></Icon>
